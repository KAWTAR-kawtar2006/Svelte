<script>
  //   import Compteur from "../components/Compteur.svelte";
  import UserCard from "../components/UserCard.svelte";

  const users = [
    { name: "Issrae", age: 24, email: "issrae@gmail.com", note: 17 },
    { name: "Kawtar", age: 19, email: "kawtar@gmail.com", note: 17 },
    { name: "alia", age: 18, email: "alia@gmail.com", note: 10 },
      { name: "hajar", age: 16, email: "hajar@gmail.com", note: 20},
        { name: "sanae", age: 18, email: "sanae@gmail.com", note: 12.5 },
  ];
</script>

<div class="container mt-4 ">
 <h2 class="title text-center mb-4 text-success fw-bold">
    Etudiants avec une note superieure a  10
  </h2>
  <div class="row g-4">
    {#each users as u}
      {#if u.note > 10}
        <div class=" col-md-6 card-hover">
          <UserCard user={u} />
        </div>
      {/if}
    {/each}
  </div>
</div> 
<style>
  .title:hover {
    color: cadetblue !important;
    text-decoration: underline;
  }
  .card-hover {
    border: 2px solid rgb(247, 244, 244) !important;
    border-radius: 10px !important;
    padding: 2px;
    
    
  }

  .card-hover:hover {
    border-color: cadetblue;
    box-shadow: 0 0 10px rgba(52, 83, 84, 0.5);
  }
  
  
</style>

